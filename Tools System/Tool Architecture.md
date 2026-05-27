# Tool Architecture

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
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
This document explains the Tool Architecture system used by silicon beings to integrate tools with AI-driven workflows. It covers the ITool interface contract, the ToolManager’s roles in registration, discovery, permission filtering, and execution orchestration, and the ToolCall and ToolResult models that represent AI tool invocations and outcomes. It also documents tool lifecycle management, execution patterns, localization support, and performance considerations. Practical examples are included for registering tools, validating parameters, and processing results.

## Project Structure
The Tool Architecture resides primarily in the core library under the Tools namespace. Supporting attributes and permission models live alongside. The silicon being runtime integrates tools via ToolManager instances and records execution outcomes to memory.

```mermaid
graph TB
subgraph "Core Tools"
ITool["ITool.cs"]
TM["ToolManager.cs"]
TD["ToolDefinition.cs"]
TC["ToolCall.cs"]
TR["ToolResult.cs"]
end
subgraph "Attributes"
TA["ToolActionAttribute.cs"]
SM["SiliconManagerOnlyAttribute.cs"]
CO["ChatOnlyAttribute.cs"]
TS["ToolScenarioAttribute.cs"]
end
subgraph "Permissions"
PAC["ToolActionPermissionConfig.cs"]
PAH["ToolActionPermissionHelper.cs"]
end
subgraph "Localization"
LANG["Language.cs"]
end
subgraph "Runtime Integration"
BE["DefaultSiliconBeing.cs"]
BEF["DefaultSiliconBeingFactory.cs"]
SBM["SiliconBeingManager.cs"]
MEM["Memory.cs"]
end
ITool --> TM
TM --> TD
TM --> TR
TM --> TA
TM --> SM
TM --> CO
TM --> TS
TM --> PAC
TM --> PAH
TM --> LANG
TM --> BE
TM --> MEM
BE --> SBM
```

**Diagram sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)

## Core Components
- ITool: Defines the contract for tools invoked by AI, including identity, description, localized display name, parameter schema, and execution method.
- ToolManager: Central coordinator for tool discovery, registration, permission filtering, and execution. Provides tool definitions for AI requests and records execution outcomes.
- ToolDefinition: Lightweight DTO for tool metadata and parameter schema sent to AI systems.
- ToolCall: Represents a single tool invocation parsed from AI responses.
- ToolResult: Standardized result model with success flag, message, and optional structured data.

Key responsibilities:
- ITool: Expose Name, Description, GetDisplayName(language), GetParameterSchema(), Execute(callerId, parameters).
- ToolManager: Register tools, scan assemblies, build filtered tool definitions, enforce action-level permissions, convert JSON parameter types, execute tools, and record outcomes.
- ToolCall: Hold Id, Name, and Arguments for downstream execution.
- ToolResult: Provide factory methods for success/failure and carry structured results.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Architecture Overview
The Tool Architecture integrates AI-driven tool discovery and execution with permission-aware filtering and runtime safety checks. The silicon being runtime composes a ToolManager per being, scans plugin assemblies for tools, filters definitions by scenario and permissions, and executes tools with robust error handling and memory logging.

```mermaid
sequenceDiagram
participant AI as "AI System"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Perm as "Permissions"
participant Mem as "Memory"
AI->>TM : Request tool definitions (scenarios, permissions)
TM->>TM : Build definitions (filter by scenario/actions)
TM-->>AI : ToolDefinition[] with JSON schema
AI->>TM : ExecuteTool(name, args, being, projectId?)
TM->>Perm : Resolve effective permissions (global + project)
Perm-->>TM : Effective permissions
TM->>TM : Convert parameters (JsonElement -> native types)
TM->>Tool : Execute(callerId, convertedParams)
Tool-->>TM : ToolResult
TM->>Mem : Record execution outcome
TM-->>AI : ToolResult
```

**Diagram sources**
- [ToolManager.cs:245-289](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L289)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

## Detailed Component Analysis

### ITool Interface Design
ITool defines the minimal contract for tools:
- Identity: Name (function name for AI), Description (human-readable).
- Localization: GetDisplayName(language) supports multi-language display names.
- Parameter Schema: GetParameterSchema() returns a JSON Schema describing parameters; top-level type must be object.
- Execution: Execute(callerId, parameters) returns a ToolResult.

Design notes:
- JSON Schema is the canonical parameter specification for AI tool calls.
- Caller identification enables permission checks and audit trails.
- Localization support is explicit via Language input.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)

### ToolManager: Registration, Discovery, and Execution Coordination
Responsibilities:
- Registration: RegisterTool(tool) stores tool by Name and captures scenario/action/chat-only metadata.
- Discovery: ScanAssembly(assembly) and ScanAllPluginAssemblies() reflectively discover ITool implementations, honoring curator-only filtering.
- Definitions: GetToolDefinitions() produce ToolDefinition objects for AI requests, optionally filtered by scenario and action permissions.
- Execution: ExecuteTool(name, parameters, being, projectId?) performs runtime permission checks, parameter conversion, tool invocation, and outcome recording.

Key mechanisms:
- Attribute-based metadata: ToolScenarioAttribute, ToolActionAttribute, SiliconManagerOnlyAttribute, ChatOnlyAttribute.
- Permission filtering: Action-level filtering via ToolActionPermissionConfig and ToolActionPermissionHelper; supports merging global and project-level permissions.
- Parameter conversion: Converts System.Text.Json JsonElement values to native .NET types for tool consumption.
- Outcome logging: Records successes and failures to the being’s memory.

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
-Dictionary~string,ToolScenarioFlag~ _toolScenarios
-Dictionary~string,string[]~ _toolActions
-HashSet~string~ _chatOnlyTools
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAllPluginAssemblies() int
+GetToolDefinitions() ToolDefinition[]
+GetToolDefinitions(scenario, beingId, permissions) ToolDefinition[]
+ExecuteTool(name, parameters, being, projectId) ToolResult
-ConvertParameters(params) Dictionary~string,object~
-RecordToolExecutionToMemory(being, name, result)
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
+Successful(message, data)
+Failed(message)
}
ITool <|.. ConcreteTool : "implemented by"
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "produces"
ToolManager --> ToolResult : "returns"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)
- [ToolManager.cs:245-289](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L289)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)
- [ToolManager.cs:94-171](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L171)
- [ToolManager.cs:181-239](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L239)
- [ToolManager.cs:245-289](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L289)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

### ToolCall and ToolResult Models
- ToolCall: Represents a single tool invocation parsed from AI responses. Fields include Id, Name, and Arguments (Dictionary<string, object>).
- ToolResult: Encapsulates execution outcome with Success, Message, and optional Data. Factory methods create success or failure results.

Processing logic:
- ToolCall.Arguments are passed to ITool.Execute after conversion to native types by ToolManager.ConvertParameters.
- ToolResult is recorded to memory by ToolManager for auditability.

```mermaid
flowchart TD
Start(["Tool Call Received"]) --> Parse["Parse ToolCall.Id, Name, Arguments"]
Parse --> Convert["Convert JsonElement values to native types"]
Convert --> Lookup["Lookup tool by Name in ToolManager"]
Lookup --> Found{"Tool found?"}
Found --> |No| Fail["Return ToolResult.Failed"]
Found --> |Yes| Exec["Invoke tool.Execute(callerId, convertedParams)"]
Exec --> Result["Receive ToolResult"]
Result --> Record["Record to Memory (success/failure)"]
Record --> End(["Done"])
Fail --> End
```

**Diagram sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

### Tool Lifecycle Management and Execution Patterns
Lifecycle stages:
- Registration: Tools are registered via RegisterTool or discovered via assembly scanning.
- Definition: ToolManager builds ToolDefinition objects for AI requests, applying scenario and permission filters.
- Invocation: AI sends ToolCall; ToolManager resolves tool, validates permissions, converts parameters, executes, and records outcomes.
- Auditing: Outcomes are stored in the silicon being’s memory for later retrieval.

Patterns:
- Reflection-based discovery ensures extensibility without hard wiring tool types.
- Permission-aware filtering prevents misuse while preserving flexibility.
- Parameter conversion ensures compatibility between JSON deserialization and tool expectations.

**Section sources**
- [ToolManager.cs:59-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L59-L84)
- [ToolManager.cs:94-171](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L171)
- [ToolManager.cs:245-289](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L289)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

### Integration with the AI System
- Tool definitions are produced as ToolDefinition objects containing Name, Description, and Parameters (JSON Schema). These are sent to AI clients to enable function calling.
- During execution, ToolManager merges global and project-level permissions to ensure runtime safety and prevent bypassing restrictions via cached schemas.
- Results are standardized via ToolResult and recorded to memory for transparency and auditing.

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

### Examples

#### Example 1: Tool Registration and Discovery
- Register a tool instance manually: call ToolManager.RegisterTool(yourTool).
- Discover tools from an assembly: ToolManager.ScanAssembly(assembly) or ToolManager.ScanAllPluginAssemblies().
- Curator-only filtering: construct ToolManager(true) to restrict to tools marked with SiliconManagerOnlyAttribute.

References:
- [ToolManager.cs:62-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L62-L84)
- [ToolManager.cs:94-171](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L171)
- [ToolManager.cs:181-239](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L239)

#### Example 2: Parameter Validation and Conversion
- AI sends ToolCall.Arguments as mixed JsonElement types.
- ToolManager.ConvertParameters converts values to native types (string, int, bool, double, arrays, objects).
- Tools receive strongly typed parameters via ITool.Execute.

References:
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ITool.cs:51](file://src/SiliconLife.Core/Tools/ITool.cs#L51)

#### Example 3: Result Processing and Memory Recording
- ToolResult.Success indicates success; ToolResult.Message carries a user-visible message; ToolResult.Data holds structured data.
- ToolManager records outcomes to the silicon being’s memory for auditability.

References:
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

## Dependency Analysis
- ToolManager depends on:
  - ITool implementations for execution.
  - Attributes (ToolActionAttribute, SiliconManagerOnlyAttribute, ChatOnlyAttribute, ToolScenarioAttribute) for metadata.
  - Permissions (ToolActionPermissionConfig, ToolActionPermissionHelper) for runtime filtering.
  - Language for localized display names.
  - Memory for outcome logging.
- ToolCall and ToolResult are consumed by ToolManager and returned to callers.

```mermaid
graph LR
TM["ToolManager.cs"] --> IT["ITool.cs"]
TM --> TA["ToolActionAttribute.cs"]
TM --> SM["SiliconManagerOnlyAttribute.cs"]
TM --> CO["ChatOnlyAttribute.cs"]
TM --> TS["ToolScenarioAttribute.cs"]
TM --> PAC["ToolActionPermissionConfig.cs"]
TM --> PAH["ToolActionPermissionHelper.cs"]
TM --> LANG["Language.cs"]
TM --> MEM["Memory.cs"]
TM --> TD["ToolDefinition.cs"]
TM --> TR["ToolResult.cs"]
TM --> TC["ToolCall.cs"]
```

**Diagram sources**
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)

**Section sources**
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)

## Performance Considerations
- Assembly scanning: Reflection-based discovery can be expensive. Prefer registering tools explicitly when feasible to reduce startup overhead.
- Parameter conversion: Converting JsonElement values is recursive; keep parameter schemas concise and avoid deeply nested structures when possible.
- Permission filtering: Action enum filtering clones and modifies schemas; cache results at the AI request level to minimize repeated work.
- Memory writes: Recording outcomes to memory are synchronous; batch or throttle if high-frequency tool execution is expected.
- Concurrency: ToolManager uses a lock internally; avoid holding locks during tool execution to prevent contention.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Ensure the tool is registered or discovered via assembly scanning. Verify Name matches the tool call.
  - Reference: [ToolManager.cs:537-541](file://src/SiliconLife.Core/Tools/ToolManager.cs#L537-L541)
- Permission denied: Confirm ToolActionPermissionConfig allows the invoked action; consider project-level restrictions via projectId.
  - Reference: [ToolManager.cs:548-571](file://src/SiliconLife.Core/Tools/ToolManager.cs#L548-L571)
- Parameter type errors: Validate JSON schema and ensure parameters match expected types; rely on ToolManager.ConvertParameters to normalize types.
  - Reference: [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- Execution failures: Inspect ToolResult.Message and logs; ToolManager records failures to memory for diagnosis.
  - Reference: [ToolManager.cs:584-592](file://src/SiliconLife.Core/Tools/ToolManager.cs#L584-L592), [ToolManager.cs:723-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L723-L739)

**Section sources**
- [ToolManager.cs:537-541](file://src/SiliconLife.Core/Tools/ToolManager.cs#L537-L541)
- [ToolManager.cs:548-571](file://src/SiliconLife.Core/Tools/ToolManager.cs#L548-L571)
- [ToolManager.cs:584-592](file://src/SiliconLife.Core/Tools/ToolManager.cs#L584-L592)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:723-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L723-L739)

## Conclusion
The Tool Architecture provides a robust, extensible framework for integrating tools into AI-driven workflows. ITool defines a clear contract, ToolManager orchestrates discovery, permission filtering, and execution, and ToolCall/ToolResult standardize invocation and outcomes. With attribute-driven metadata and localization support, the system balances flexibility and safety while enabling transparent auditing through memory logging.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Metadata and Localization Support
- Localized display names: ITool.GetDisplayName(language) supports multi-language presentation.
- Scenario flags: ToolScenarioAttribute enables scoping tools to specific scenarios.
- Action-level permissions: ToolActionAttribute declares available actions; ToolActionPermissionConfig and ToolActionPermissionHelper manage allowances.
- Curator-only tools: SiliconManagerOnlyAttribute restricts tool availability to curated beings.
- Chat-only tools: ChatOnlyAttribute marks tools restricted to chat scenarios.

**Section sources**
- [ITool.cs:37](file://src/SiliconLife.Core/Tools/ITool.cs#L37)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
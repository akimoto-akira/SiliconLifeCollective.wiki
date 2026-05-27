# Tool Calling System

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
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
This document explains the AI tool calling system integration. It focuses on how the ContextManager injects tool definitions into AI prompts, how tools are defined and executed, and how results and errors are handled. It also covers permission filtering, schema-driven parameter validation, and security considerations for safe tool execution.

## Project Structure
The tool calling system spans two core namespaces:
- AI: orchestrates context building, request construction, and tool call handling
- Tools: defines the tool contract, tool definitions, execution results, and the tool manager

```mermaid
graph TB
subgraph "AI"
CM["ContextManager"]
AIReq["AIRequest"]
AIResp["AIResponse"]
end
subgraph "Tools"
TM["ToolManager"]
IT["ITool"]
TD["ToolDefinition"]
TC["ToolCall"]
TR["ToolResult"]
end
CM --> AIReq
CM --> AIResp
AIReq --> TD
AIResp --> TC
CM --> TM
TM --> IT
TM --> TR
```

**Diagram sources**
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ToolManager.cs:245-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L355)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)

**Section sources**
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ToolManager.cs:245-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L355)

## Core Components
- ContextManager: builds AI requests, injects tool definitions, handles tool call loops, streams responses, and records token usage.
- ToolManager: discovers, registers, filters, and executes tools; converts JSON parameters to native types; records execution outcomes.
- ToolDefinition: describes tool name, description, and parameter schema for AI clients.
- ToolCall: carries tool name and arguments parsed from AI responses.
- ToolResult: standardized result envelope with success flag, message, and optional structured data.
- ITool: the contract that tools implement, including parameter schema and execution method.

**Section sources**
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)

## Architecture Overview
The system integrates AI clients with a tool execution engine. The flow:
- ContextManager constructs an AIRequest with system prompts, memory/knowledge context, conversation history, and tool definitions.
- AI responds with either plain text or tool_calls.
- If tool_calls are present, ContextManager executes tools via ToolManager, serializes results, and persists them to history so the AI can continue.
- Streaming mode is supported with chunk delivery and cancellation handling.

```mermaid
sequenceDiagram
participant User as "Caller"
participant CM as "ContextManager"
participant AI as "IAIClient"
participant TM as "ToolManager"
participant Tool as "ITool"
User->>CM : "GetResponse(...)"
CM->>CM : "BuildRequest(scenario, tools)"
CM->>AI : "Chat(AIRequest)"
AI-->>CM : "AIResponse (content or tool_calls)"
alt "Has tool_calls"
CM->>TM : "ExecuteTool(name, args)"
TM->>Tool : "Execute(callerId, params)"
Tool-->>TM : "ToolResult"
TM-->>CM : "ToolResult"
CM->>CM : "SerializeToolResult -> ChatMessage"
CM->>CM : "Persist messages"
CM->>AI : "Chat(AIRequest with tool results)"
AI-->>CM : "Final response"
else "Plain text"
CM->>CM : "AddAssistantMessage"
end
CM-->>User : "AIResponse"
```

**Diagram sources**
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

## Detailed Component Analysis

### ContextManager: Tool Injection and Execution Loop
- Tool injection: When building the AI request, ContextManager queries ToolManager for tool definitions filtered by scenario and effective permissions. These definitions are attached to the AI request for the client to support tool-calling.
- Tool call loop: On receiving tool_calls, ContextManager executes tools, serializes results into Tool role messages, persists them, and re-invites the AI to continue until a plain text response is produced.
- Streaming: Supports streaming with chunk delivery and cancellation; falls back to non-streaming if unsupported.
- Token usage: Records prompt/completion/total tokens when available.

Key behaviors and responsibilities:
- BuildRequest: assembles system prompts, memory/knowledge context, conversation history, and tool definitions.
- ExecuteToolCalls: iterates tool calls, delegates to ToolManager, serializes results, and creates Tool role messages.
- PersistAndDeliverToolCallRound: persists intermediate tool results and signals continuation.
- GetResponse / GetResponseAsync / GetResponseStreamAsync: orchestrate the end-to-end flow.

```mermaid
flowchart TD
Start(["BuildRequest"]) --> InjectTools["Inject Tool Definitions"]
InjectTools --> CallAI["Call IAIClient.Chat/ChatAsync"]
CallAI --> Decision{"Has Tool Calls?"}
Decision --> |Yes| Exec["ExecuteToolCalls"]
Exec --> Serialize["Serialize ToolResult"]
Serialize --> Persist["Persist Tool Messages"]
Persist --> Reinvoke["Re-invoke AI with results"]
Reinvoke --> Decision
Decision --> |No| Finalize["AddAssistantMessage or Stream Final"]
Finalize --> End(["Return AIResponse"])
```

**Diagram sources**
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)

**Section sources**
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)

### ToolDefinition: Parameter Schema Contract
- Purpose: describes a tool’s name, description, and parameter schema for inclusion in AI requests.
- Parameter schema: a JSON Schema dictionary describing tool parameters. The schema is provided by each tool via ITool.GetParameterSchema.

Design notes:
- Name and Description are surfaced to the AI to enable function calling.
- Parameters is a Dictionary representing a JSON Schema; it is used by AI clients to validate and parse tool arguments.

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ITool.cs:40-43](file://src/SiliconLife.Core/Tools/ITool.cs#L40-L43)

### ToolCall: Tool Invocation Contract
- Fields: Id, Name, and Arguments.
- Produced by AI clients when tool-calling is requested; consumed by ContextManager to execute tools.

Processing:
- ContextManager passes ToolCall to ToolManager.ExecuteTool.
- ToolManager converts JSON values to native types and applies permission checks before invoking the tool.

**Section sources**
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)

### ToolManager: Discovery, Filtering, Execution, and Validation
- Registration and discovery: Tools are registered or scanned from assemblies. Attributes control scenario visibility and action-level permissions.
- Permission filtering: Tool schemas can be filtered to remove disabled actions for a specific being. Effective permissions merge global and project-level restrictions at runtime.
- Execution: Converts JSON parameters to native types, validates action permissions, executes the tool, and records outcomes to memory.
- Safety: Returns standardized ToolResult; logs failures and prevents execution if all declared actions are disabled.

```mermaid
classDiagram
class ToolManager {
+int ToolCount
+RegisterTool(tool)
+ScanAssembly(assembly)
+ScanAssemblyAll(assembly)
+ScanAllPluginAssemblies()
+ScanAllPluginAssembliesAll()
+GetToolDefinitions(...)
+GetToolDefinitions(required, beingId, permissions)
+FilterActionEnum(schema, declared, permissions, toolName)
+IsActionAllowed(toolName, actionName, permissions) bool
+GetDeclaredActions(toolName) string[]
+GetAllDeclaredActions() Dictionary
+IsChatOnlyTool(toolName) bool
+ExecuteTool(name, parameters, being, projectId) ToolResult
+GetTool(name) ITool?
+HasTool(name) bool
+GetToolNames() string[]
}
class ITool {
<<interface>>
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "produces"
```

**Diagram sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

**Section sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:417-463](file://src/SiliconLife.Core/Tools/ToolManager.cs#L417-L463)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)

### ToolResult: Standardized Outcome
- Fields: Success, Message, Data.
- Factory methods: Successful(message, data?) and Failed(message).
- Serialization: ContextManager serializes ToolResult into a JSON payload for AI consumption.

**Section sources**
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ContextManager.cs:635-656](file://src/SiliconLife.Core/AI/ContextManager.cs#L635-L656)

### ITool: Tool Contract and Schema
- Name and Description: used in UI and tool definitions.
- GetDisplayName: localized presentation.
- GetParameterSchema: JSON Schema describing parameters; must be an object schema.
- Execute: performs the tool operation and returns ToolResult.

**Section sources**
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)

## Dependency Analysis
- ContextManager depends on:
  - IAIClient for chat and streaming.
  - ToolManager for tool definitions and execution.
  - Memory and localization services for context augmentation and logging.
- ToolManager depends on:
  - ITool implementations for execution.
  - Reflection-based scanning for tool discovery.
  - Permission helpers for runtime filtering.

```mermaid
graph LR
CM["ContextManager"] --> TM["ToolManager"]
CM --> AI["IAIClient"]
TM --> IT["ITool"]
TM --> TR["ToolResult"]
CM --> TD["ToolDefinition"]
CM --> TC["ToolCall"]
```

**Diagram sources**
- [ContextManager.cs:423-440](file://src/SiliconLife.Core/AI/ContextManager.cs#L423-L440)
- [ToolManager.cs:245-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L355)

**Section sources**
- [ContextManager.cs:423-440](file://src/SiliconLife.Core/AI/ContextManager.cs#L423-L440)
- [ToolManager.cs:245-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L355)

## Performance Considerations
- Context window: ContextManager limits recent messages to a fixed window to bound token usage.
- Streaming: Prefer streaming when supported to reduce latency and improve UX; fall back gracefully when not implemented.
- Parameter conversion: ToolManager converts JSON values to native types once per execution to minimize overhead.
- Permission filtering: Filtering action enums is performed per tool schema; cache filtered schemas only if schemas are reused across requests.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- AI client does not support streaming: ContextManager falls back to non-streaming mode and logs a warning.
- Tool not found: ToolManager returns a failed ToolResult with a descriptive message.
- All actions disabled: ToolManager skips the tool entirely or denies the action, logging warnings.
- Execution exceptions: ToolManager wraps exceptions into ToolResult.Failed and records errors to memory.
- Connection errors: ContextManager attempts fallback to global configuration when available.

Operational tips:
- Inspect logs around tool execution and permission filtering.
- Verify tool schemas and required parameters align with AI expectations.
- Confirm ToolManager registration and assembly scanning completed successfully.

**Section sources**
- [ContextManager.cs:723-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L723-L730)
- [ToolManager.cs:537-541](file://src/SiliconLife.Core/Tools/ToolManager.cs#L537-L541)
- [ToolManager.cs:554-570](file://src/SiliconLife.Core/Tools/ToolManager.cs#L554-L570)
- [ToolManager.cs:584-592](file://src/SiliconLife.Core/Tools/ToolManager.cs#L584-L592)

## Conclusion
The tool calling system integrates AI clients with a robust tool execution framework. ContextManager orchestrates tool injection, execution, and continuation, while ToolManager ensures secure, permission-aware execution with schema-driven validation. Together they provide a scalable, auditable, and user-friendly mechanism for AI-driven tool invocation.
# Tool Calling & Function Execution

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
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
This document explains how AI systems invoke tools through structured function calls in the project. It covers the ToolCall definition, parameter validation, and result processing. It also details the integration between ContextManager and ToolManager for coordinating tool execution within conversational contexts, and outlines the end-to-end tool calling workflow from AI response parsing to tool execution and result incorporation back into conversation context. Practical examples demonstrate implementing tool calling in AI responses, handling tool execution failures, and maintaining context consistency. Security considerations, input validation, and error propagation in tool execution chains are addressed.

## Project Structure
The tool calling and function execution capabilities are implemented across several core modules:
- AI orchestration and messaging: ContextManager, AIRequest, AIResponse, IAIClient
- Tool framework: ITool, ToolDefinition, ToolCall, ToolResult, ToolManager, SiliconManagerOnlyAttribute
- Example tools: CalendarTool, DiskTool, NetworkTool

```mermaid
graph TB
subgraph "AI Orchestration"
CM["ContextManager"]
AIR["AIRequest"]
AIResp["AIResponse"]
AIClient["IAIClient"]
end
subgraph "Tool Framework"
IT["ITool"]
TD["ToolDefinition"]
TC["ToolCall"]
TR["ToolResult"]
TM["ToolManager"]
SMO["SiliconManagerOnlyAttribute"]
end
subgraph "Example Tools"
CalT["CalendarTool"]
DskT["DiskTool"]
NetT["NetworkTool"]
end
CM --> AIClient
CM --> TM
CM --> AIR
CM --> AIResp
TM --> IT
TM --> TD
TM --> TR
IT --> TC
IT --> TR
CalT --> IT
DskT --> IT
NetT --> IT
```

**Diagram sources**
- [ContextManager.cs:29-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L302)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [DiskTool.cs:23-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L293)
- [NetworkTool.cs:24-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L120)

**Section sources**
- [ContextManager.cs:29-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L302)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [DiskTool.cs:23-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L293)
- [NetworkTool.cs:24-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L120)

## Core Components
- ToolCall: Represents a single tool invocation with Id, Name, and Arguments.
- ToolDefinition: Declares a tool’s name, description, and JSON Schema parameter specification for AI clients.
- ToolResult: Encapsulates execution outcome with Success flag, Message, and optional structured Data.
- ITool: Contract for tool implementations, including Name, Description, localized display name, parameter schema, and Execute method.
- ToolManager: Discovers, registers, and executes tools; exposes tool definitions to AI clients; handles concurrency and filtering by SiliconManagerOnly.
- ContextManager: Orchestrates AI requests, parses responses, executes tool calls, persists intermediate results, and maintains conversation context.
- AIRequest/AIResponse/IAIClient: Define the AI communication contract and streaming support.

Key responsibilities:
- Parameter validation and schema enforcement are performed by tools themselves via GetParameterSchema and Execute.
- ToolManager ensures only registered tools are invoked and wraps exceptions into ToolResult.
- ContextManager builds AIRequest, sends to IAIClient, handles tool_calls, serializes results, and appends them to context.

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ContextManager.cs:29-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L302)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

## Architecture Overview
The system integrates AI orchestration with tool execution in a loop:
- ContextManager constructs AIRequest from current context and tool definitions.
- IAIClient returns AIResponse, which may include ToolCalls.
- For each ToolCall, ContextManager invokes ToolManager to execute the tool and serializes the result as a Tool message.
- The process repeats until AI responds with plain text.

```mermaid
sequenceDiagram
participant User as "Caller"
participant CM as "ContextManager"
participant AIClient as "IAIClient"
participant TM as "ToolManager"
participant Tool as "ITool"
User->>CM : "GetResponse(...)"
CM->>CM : "BuildRequest()"
CM->>AIClient : "Chat(AIRequest)"
AIClient-->>CM : "AIResponse (text or tool_calls)"
alt "Has tool_calls"
CM->>CM : "PersistAndDeliverToolCallRound()"
loop "For each ToolCall"
CM->>TM : "ExecuteTool(name, callerId, args)"
TM->>Tool : "Execute(callerId, args)"
Tool-->>TM : "ToolResult"
TM-->>CM : "ToolResult"
CM->>CM : "SerializeToolResult -> ChatMessage(Role=Tool)"
CM->>CM : "Append to context"
CM->>AIClient : "Chat(AIRequest with Tool results)"
AIClient-->>CM : "AIResponse (text or tool_calls)"
end
else "Plain text"
CM->>CM : "AddAssistantMessage(content/thinking)"
end
CM-->>User : "AIResponse"
```

**Diagram sources**
- [ContextManager.cs:378-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L398)
- [ContextManager.cs:406-435](file://src/SiliconLife.Core/AI/ContextManager.cs#L406-L435)
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [IAIClient.cs:44-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L44-L61)
- [AIResponse.cs:39-40](file://src/SiliconLife.Core/AI/AIResponse.cs#L39-L40)
- [AIRequest.cs:36-36](file://src/SiliconLife.Core/AI/AIRequest.cs#L36-L36)

## Detailed Component Analysis

### ToolCall, ToolDefinition, ToolResult
- ToolCall: Carries Id, Name, and Arguments for a single tool invocation.
- ToolDefinition: Provides tool metadata and JSON Schema for AI clients to validate parameters.
- ToolResult: Standardized success/failure reporting with optional structured data.

```mermaid
classDiagram
class ToolCall {
+string Id
+string Name
+Dictionary~string,object~ Arguments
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
ToolCall --> ToolDefinition : "referenced by AI"
ToolDefinition --> ToolCall : "schema for args"
ToolCall --> ToolResult : "produces"
```

**Diagram sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### ITool and ToolManager
- ITool defines the tool contract: Name, Description, localized display name, parameter schema, and Execute.
- ToolManager registers tools, scans assemblies, exposes definitions, and executes tools safely with exception handling.

```mermaid
classDiagram
class ITool {
<<interface>>
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
class ToolManager {
-Dictionary~string,ITool~ _tools
+int ToolCount
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, callerId, parameters) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
}
ToolManager ..> ITool : "manages"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

### ContextManager and Tool Execution Loop
- ContextManager builds AIRequest, sends to IAIClient, and processes AIResponse.
- On tool_calls, it executes tools via ToolManager, serializes results, appends Tool messages, and retries AI until plain text.
- It manages conversation persistence, streaming, and fallback strategies.

```mermaid
flowchart TD
Start(["Start"]) --> BuildReq["Build AIRequest<br/>+ messages + tools"]
BuildReq --> Send["Send to IAIClient.Chat"]
Send --> Resp{"AIResponse<br/>HasToolCalls?"}
Resp --> |Yes| ExecLoop["For each ToolCall:<br/>ExecuteTool -> SerializeToolResult -> Append Tool message"]
ExecLoop --> Retry["Retry AI with updated context"]
Retry --> Resp
Resp --> |No| Save["AddAssistantMessage(content/thinking)"]
Save --> End(["End"])
```

**Diagram sources**
- [ContextManager.cs:378-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L398)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ContextManager.cs:376-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L376-L398)

**Section sources**
- [ContextManager.cs:378-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L398)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ContextManager.cs:376-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L376-L398)

### AI Communication Contracts
- AIRequest carries Model, Messages, and optional Tools.
- AIResponse carries Content, Thinking, ToolCalls, token usage, and success/error metadata.
- IAIClient defines synchronous, asynchronous, and streaming chat interfaces.

```mermaid
classDiagram
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[] Tools
}
class AIResponse {
+string Model
+string Content
+string Thinking
+ToolCall[] ToolCalls
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+bool Success
+string ErrorMessage
+bool IsStreamFinal
+HasToolCalls
}
class IAIClient {
<<interface>>
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+AIResponse Chat(AIRequest)
+Task~AIResponse~ ChatAsync(AIRequest)
+IAsyncEnumerable~AIResponse~ ChatStreamAsync(AIRequest, ct)
}
AIRequest --> ToolDefinition : "includes"
AIResponse --> ToolCall : "may include"
IAIClient --> AIRequest : "consumes"
IAIClient --> AIResponse : "produces"
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

### Example Tools: Validation and Execution Patterns
- CalendarTool: Validates action and calendar parameters, constructs registry, and performs operations; returns ToolResult with formatted messages.
- DiskTool: Validates action/path, performs read/replace/write operations via executors, truncates long outputs, and returns ToolResult.
- NetworkTool: Validates URL scheme/method, flattens headers, performs HTTP request via executor, truncates long responses, and returns ToolResult.

```mermaid
flowchart TD
A["Receive parameters"] --> V1{"Required params present?"}
V1 --> |No| E1["Return ToolResult.Failed"]
V1 --> |Yes| V2{"Validation passes?"}
V2 --> |No| E2["Return ToolResult.Failed"]
V2 --> |Yes| Exec["Perform operation"]
Exec --> R["Return ToolResult.Successful or Failed"]
```

**Diagram sources**
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)
- [DiskTool.cs:88-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L88-L293)
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)

**Section sources**
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)
- [DiskTool.cs:88-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L88-L293)
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)

## Dependency Analysis
- ContextManager depends on IAIClient for AI communication and ToolManager for tool execution.
- ToolManager depends on ITool implementations and uses reflection-based scanning to discover tools.
- Tools depend on executor pipelines (e.g., DiskExecutor, NetworkExecutor) for actual operations.
- SiliconManagerOnlyAttribute controls visibility of tools to non-curator beings.

```mermaid
graph LR
CM["ContextManager"] --> AIClient["IAIClient"]
CM --> TM["ToolManager"]
TM --> IT["ITool"]
IT --> TR["ToolResult"]
IT --> TC["ToolCall"]
TM --> TD["ToolDefinition"]
IT --> CalT["CalendarTool"]
IT --> DskT["DiskTool"]
IT --> NetT["NetworkTool"]
SMO["SiliconManagerOnlyAttribute"] -.-> IT
```

**Diagram sources**
- [ContextManager.cs:29-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L302)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [DiskTool.cs:23-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L293)
- [NetworkTool.cs:24-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L120)

**Section sources**
- [ContextManager.cs:29-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L302)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)

## Performance Considerations
- Streaming responses: ContextManager supports streaming via IAIClient.ChatStreamAsync and delivers incremental content to the IM layer. When unsupported, it falls back to non-streaming.
- Output truncation: Tools truncate long outputs to prevent excessive token usage and UI lag (e.g., DiskTool and NetworkTool).
- Concurrency: ToolManager uses locks around tool registry operations to ensure thread safety during registration and lookup.
- Persistence batching: ContextManager commits messages as read only after successful AI processing to avoid redundant retries.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- AI client connectivity errors: ContextManager attempts fallback to global configuration and logs warnings; inspect error messages and retry policies.
- Tool not found: ToolManager returns a failed ToolResult when a tool name is not registered; verify ToolManager registration and scanning logic.
- Tool execution failures: ToolManager catches exceptions and returns a failed ToolResult with a descriptive message; check tool-specific validations and executor pipelines.
- Streaming mode mismatches: If streaming is required but not implemented, ContextManager falls back to non-streaming; confirm IAIClient capability and configuration.
- Unread messages retention: On AI failure, messages remain unread to allow retry on next tick; ensure proper error handling and diagnostics.

**Section sources**
- [ContextManager.cs:428-434](file://src/SiliconLife.Core/AI/ContextManager.cs#L428-L434)
- [ContextManager.cs:503-511](file://src/SiliconLife.Core/AI/ContextManager.cs#L503-L511)
- [ContextManager.cs:513-521](file://src/SiliconLife.Core/AI/ContextManager.cs#L513-L521)
- [ToolManager.cs:184-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L184-L201)

## Conclusion
The system provides a robust, extensible framework for AI-driven tool calling:
- Structured ToolCall and ToolDefinition enable precise parameter schemas and safe invocation.
- ToolManager centralizes tool lifecycle and execution with strong error handling.
- ContextManager orchestrates the tool loop, preserves context, and supports streaming and fallbacks.
- Example tools illustrate validation, executor integration, and output management.
Adhering to the patterns documented here ensures secure, maintainable, and efficient tool calling integrations.